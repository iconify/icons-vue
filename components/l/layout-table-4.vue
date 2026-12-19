<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eg-d89b0d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eg-d89b0d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-table-4" /></template>
