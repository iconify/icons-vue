<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ablnakbbs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ablnakbbs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:warning-alert" /></template>
