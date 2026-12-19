<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v-_4br9pn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v-_4br9pn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chevron-down-left-up-right" /></template>
