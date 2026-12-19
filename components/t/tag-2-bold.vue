<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zzi_4bc9n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zzi_4bc9n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:tag-2-bold" /></template>
