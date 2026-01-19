# Time-series-analysis
# Install (only once)
install.packages("ggplot2")

# Load library
library(ggplot2)

# Optional: Increase plot size in Jupyter / IRkernel
options(repr.plot.width = 10, repr.plot.height = 6)

# Convert timestamp to POSIXct (IMPORTANT)
traffic_data$timestamp <- as.POSIXct(traffic_data$timestamp)

# Time-series network traffic plot
ggplot(traffic_data, aes(x = timestamp, y = bytes_transferred)) +
  geom_line(color = "blue", linewidth = 1) +
  labs(
    title = "Network Traffic Over Time",
    x = "Timestamp",
    y = "Bytes Transferred"
  ) +
  theme_minimal() +
  theme(
    plot.title = element_text(hjust = 0.5, size = 16, face = "bold"),
    axis.title.x = element_text(size = 12, face = "bold"),
    axis.title.y = element_text(size = 12, face = "bold")
  )
