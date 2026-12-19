<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ac8gjjejl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ac8gjjejl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:traffic-sign-straight-left-right" /></template>
