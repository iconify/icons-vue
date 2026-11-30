<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kbo51o26x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kbo51o26x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:corner-left-up" /></template>
