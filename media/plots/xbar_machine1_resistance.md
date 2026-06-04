```r

# Ensure ggplot2 is loaded explicitly

library(ggplot2)



# Filter the data for Machine 1, Pressure 200kPa, and Temperature 338K

data_filtered <- X003[X003$Machine == 1 & X003$Pressure == 200 & X003$Temperature == 338, ]



# Convert PartResistance to a numeric type, handling any non-numeric values

data_filtered$PartResistance <- as.numeric(as.character(data_filtered$PartResistance))



# Remove rows with NA in PartResistance after conversion

data_filtered <- na.omit(data_filtered)



# Define a subgroup size

subgroup_size <- 5



# Calculate how many full subgroups can be formed

num_full_subgroups <- floor(nrow(data_filtered) / subgroup_size)

effective_data_points <- num_full_subgroups * subgroup_size



# Initialize plotly_xbar to an empty object in case of errors

plotly_xbar <- plotly_empty() %>% layout(title = paste("Could not create X-bar chart. Check data and filters."))



# Check if there is enough data for at least one FULL subgroup of the defined size

if (effective_data_points < subgroup_size) {

    print(paste("Not enough data points to create an X-bar chart with full subgroups of size", subgroup_size, " . Found only", nrow(data_filtered), "total data points after filtering."))

    plotly_xbar <- plotly_empty() %>% layout(title = paste("Not enough data to create X-bar chart for Machine 1 at P=200kPa, T=338K (Found", nrow(data_filtered), "points)"))

} else {

    # Extract the relevant data for QCC

    qcc_data <- data_filtered$PartResistance[1:effective_data_points]

    

    # Check for variability in the data before creating the qcc object

    if (length(unique(qcc_data)) <= 1) {

        print("Error: Not enough variability in the filtered data to create an X-bar chart (all values are constant).")

        plotly_xbar <- plotly_empty() %>% layout(title = "Error: No variability in data for X-bar chart")

    } else {

        # Use tryCatch to gracefully handle potential errors during qcc object creation

        xbar_chart_obj <- tryCatch({

            qcc(

                qcc_data,

                type = "xbar",

                sizes = subgroup_size,

                plot = FALSE

            )

        }, error = function(e) {

            message("Error creating qcc object: ", e$message)

            return(NULL)

        })



        # Check if the qcc object was successfully created and is of the expected class/type

        if (is.null(xbar_chart_obj) || !inherits(xbar_chart_obj, "qcc") || !is.list(xbar_chart_obj)) {

            print(paste("Failed to create a valid X-bar chart object for Machine 1 at P=200kPa, T=338K. Data might be problematic or lack variation, or qcc returned an unexpected object type."))

            plotly_xbar <- plotly_empty() %>% layout(title = paste("Failed to create X-bar chart for Machine 1 at P=200kPa, T=338K (Data Problematic/Unexpected qcc Output)"))

        } else {

            # Add robust checks for essential components within the qcc object

            valid_components <- TRUE

            error_message_detail <- ""



            if (!("statistics" %in% names(xbar_chart_obj))) {

                valid_components <- FALSE

                error_message_detail <- "'statistics' component is missing."

            } else if (!is.list(xbar_chart_obj$statistics)) {

                valid_components <- FALSE

                error_message_detail <- "'statistics' component is not a list."

            } else if (!("mean" %in% names(xbar_chart_obj$statistics))) {

                valid_components <- FALSE

                error_message_detail <- "'mean' component missing from 'statistics'."

            } else if (is.null(xbar_chart_obj$statistics$mean) ||

                       is.null(xbar_chart_obj$center) ||

                       is.null(xbar_chart_obj$limits)) {

                valid_components <- FALSE

                error_message_detail <- "Essential components (mean, center, or limits) are NULL."

            }



            if (!valid_components) {

                print(paste("Error: The qcc object was created, but its internal structure is invalid or essential components are missing/NULL. Reason:", error_message_detail))

                plotly_xbar <- plotly_empty() %>% 

                    layout(title = paste("Error: Invalid qcc object (", error_message_detail, " )"))

            } else {

                # Extract statistics and limits to create a ggplot object

                means <- as.numeric(xbar_chart_obj$statistics$mean)

                cl <- xbar_chart_obj$center

                ucl <- xbar_chart_obj$limits[2]

                lcl <- xbar_chart_obj$limits[1]



                # Create a data frame for ggplot

                plot_data <- data.frame(

                    subgroup = seq_along(means),

                    mean = means

                )



                # Create the ggplot object

                p <- ggplot(plot_data, aes(x = subgroup, y = mean)) +

                    geom_line(color = "#0072B2") +

                    geom_point(color = "#0072B2") +

                    geom_hline(yintercept = cl, linetype = "dashed", color = "#D55E00", aes(text = paste("CL:", round(cl, 3)))) +

                    geom_hline(yintercept = ucl, linetype = "dashed", color = "#D55E00", aes(text = paste("UCL:", round(ucl, 3)))) +

                    geom_hline(yintercept = lcl, linetype = "dashed", color = "#D55E00", aes(text = paste("LCL:", round(lcl, 3)))) +

                    labs(

                        title = "X-bar Control Chart for Part Resistance (Machine 1)",

                        x = "Subgroup",

                        y = "Subgroup Mean Part Resistance"

                    ) +

                    theme_minimal() +

                    theme(

                        axis.title.x = element_text(size = 18),

                        axis.title.y = element_text(size = 18),

                        axis.text.x = element_text(size = 14),

                        axis.text.y = element_text(size = 14),

                        panel.background = element_rect(fill = "white", colour = "white"),

                        plot.background = element_rect(fill = "white", colour = "white")

                    )



                # Convert to plotly

                plotly_xbar <- ggplotly(p, tooltip = c("subgroup", "mean", "text"))

            }

        }

    }

}



# Define file paths

plotly_file <- paste0("media/plots/", chart_name, ".html")

r_code_file <- paste0("media/plots/", chart_name, ".md")



# Save the plotly widget as an HTML file

saveWidget(plotly_xbar, file = plotly_file, selfcontained = TRUE)



# Display the plot

print(plotly_xbar)

```
