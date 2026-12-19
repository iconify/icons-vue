<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dbt1-vb8h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dbt1-vb8h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:path-dot-to-arrow" /></template>
