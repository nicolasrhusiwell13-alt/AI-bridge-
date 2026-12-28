
import { z } from "zod";

type Agent = {
  name: string;
  role: string;
  answer: (task: string) => Promise<string>;
};

// Agente GPT simulado
const gptAgent: Agent = {
  name: "GPT",
  role: "Analista",
  answer: async (task) =>
    `Minha análise inicial sobre "${task}": precisamos dividir o problema em etapas e avaliar as alternativas.`
};

// Agente Claude simulado
const claudeAgent: Agent = {
  name: "Claude",
  role: "Revisor",
  answer: async (task) =>
    `Minha revisão sobre "${task}": devemos verificar os riscos, comparar as opções e melhorar o plano.`
};

// Coordenador do AI Bridge
async function runBridge(task: string) {
  const agents = [gptAgent, claudeAgent];

  const results = await Promise.all(
    agents.map(async (agent) => ({
      agent: agent.name,
      role: agent.role,
      response: await agent.answer(task)
    }))
  );

  return {
    project: "AI Bridge",
    task,
    results
  };
}

// Teste inicial
const taskSchema = z.string().min(1);

const task = taskSchema.parse(
  process.argv.slice(2).join(" ") || "Como criar um jogo mobile?"
);

const report = await runBridge(task);

console.log(JSON.stringify(report, null, 2));
