<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fgbykccux.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fgbykccux"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:question" /></template>
