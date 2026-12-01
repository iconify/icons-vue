<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i24s-qc4k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i24s-qc4k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:circle-pause-filled" /></template>
