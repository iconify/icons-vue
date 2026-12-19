<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hzdlogicn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hzdlogicn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle-text-off" /></template>
