<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g5g8djrwp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g5g8djrwp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-text-to-video" /></template>
