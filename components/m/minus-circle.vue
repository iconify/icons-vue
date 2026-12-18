<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/owly033wx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="owly033wx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:minus-circle" /></template>
