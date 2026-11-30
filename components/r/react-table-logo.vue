<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/ccd3vrbcw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ccd3vrbcw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:react-table-logo" /></template>
