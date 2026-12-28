<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y17_43bfg.css';
import '../../css/e/e3s-pcbpm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="y17_43bfg"/><path class="e3s-pcbpm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:car-zap-filled" /></template>
