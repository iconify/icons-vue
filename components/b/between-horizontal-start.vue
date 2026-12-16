<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k8due9j1t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k8due9j1t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="hugeicons:between-horizontal-start" /></template>
