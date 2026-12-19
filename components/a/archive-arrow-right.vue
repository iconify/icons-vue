<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sgbagnbuh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sgbagnbuh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:archive-arrow-right" /></template>
