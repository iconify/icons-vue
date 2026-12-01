<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s7zfq1bds.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s7zfq1bds"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:medical-cross-circle-filled" /></template>
