using System;
using System.IO;
using System.Collections.Generic;

public class PaymentProcessor
{
    public static void Main(string[] args)
    {
        if (args.Length != 1)
        {
            Console.WriteLine("Usage: payment-processor <config_file>");
            Environment.Exit(1);
        }

        string configFilePath = args[0];

        if (!File.Exists(configFilePath))
        {
            Console.WriteLine($"Error: Configuration file '{configFilePath}' not found.");
            Environment.Exit(1);
        }

        string configContent = File.ReadAllText(configFilePath);

        if (string.IsNullOrWhiteSpace(configContent))
        {
            Console.WriteLine($"Error: Configuration file '{configFilePath}' is empty.");
            Environment.Exit(1);
        }

        Dictionary<string, string> config = new Dictionary<string, string>();

        string[] lines = configContent.Split(new[] { Environment.NewLine }, StringSplitOptions.None);

        foreach (string line in lines)
        {
            if (string.IsNullOrWhiteSpace(line))
            {
                continue;
            }

            string[] keyValue = line.Split(new[] { ':' }, 2);

            if (keyValue.Length != 2)
            {
                Console.WriteLine($"Error: Invalid configuration file format: '{line}'");
                Environment.Exit(1);
            }

            config[keyValue[0].Trim()] = keyValue[1].Trim();
        }

        string merchantId = config["merchant_id"];
        string merchantKey = config["merchant_key"];

        try
        {
            PaymentProcessor paymentProcessor = new PaymentProcessor(merchantId, merchantKey);
            paymentProcessor.ProcessPayment();
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error: {ex.Message}");
            Environment.Exit(1);
        }
    }

    private string _merchantId;
    private string _merchantKey;

    public PaymentProcessor(string merchantId, string merchantKey)
    {
        _merchantId = merchantId;
        _merchantKey = merchantKey;
    }

    public void ProcessPayment()
    {
        // Payment processing logic here
    }
}