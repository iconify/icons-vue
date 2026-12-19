<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rqy35zbsz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rqy35zbsz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-bookmark" /></template>
