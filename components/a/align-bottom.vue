<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rx6oayrhk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rx6oayrhk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-bottom" /></template>
