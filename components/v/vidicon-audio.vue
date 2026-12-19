<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bhayq-20h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bhayq-20h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:vidicon-audio" /></template>
