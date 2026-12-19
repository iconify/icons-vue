<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pg_kln5ns.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pg_kln5ns"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:dns" /></template>
