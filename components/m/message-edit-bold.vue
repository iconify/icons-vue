<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p45w5qbxt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p45w5qbxt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:message-edit-bold" /></template>
