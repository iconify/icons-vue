<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rvxp3rcnd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rvxp3rcnd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:file-spreadsheet-filled" /></template>
