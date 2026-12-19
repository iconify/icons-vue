<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o8zs_cc5o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o8zs_cc5o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:message-add-2-bold" /></template>
