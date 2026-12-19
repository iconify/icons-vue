<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oscd0jjip.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oscd0jjip"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layer" /></template>
