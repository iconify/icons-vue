<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x5q3_wbkn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x5q3_wbkn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:parking-filled" /></template>
