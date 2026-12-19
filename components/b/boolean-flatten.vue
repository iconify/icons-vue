<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/utk8ydmuw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="utk8ydmuw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:boolean-flatten" /></template>
