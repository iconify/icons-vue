<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h97st8bpf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h97st8bpf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:brand-qwen" /></template>
