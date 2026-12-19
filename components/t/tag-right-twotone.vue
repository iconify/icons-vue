<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vxmce3khw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vxmce3khw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:tag-right-twotone" /></template>
