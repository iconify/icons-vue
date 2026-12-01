<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mq_6txbis.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mq_6txbis"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:subtitles-filled" /></template>
