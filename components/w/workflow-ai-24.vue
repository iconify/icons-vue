<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aao_vt1rr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aao_vt1rr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="octicon:workflow-ai-24" /></template>
