<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fqoh34hvk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fqoh34hvk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:grafana-logo" /></template>
