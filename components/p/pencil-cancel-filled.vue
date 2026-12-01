<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ewqsv2ofu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ewqsv2ofu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:pencil-cancel-filled" /></template>
