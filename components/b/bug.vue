<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ih1-hybfj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ih1-hybfj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bug" /></template>
