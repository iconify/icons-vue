<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qog2-zbdd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qog2-zbdd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:illustration" /></template>
