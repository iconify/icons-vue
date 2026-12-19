<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/surf49bpa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="surf49bpa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-arrow-up" /></template>
