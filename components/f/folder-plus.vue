<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i_w9qsifk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i_w9qsifk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-plus" /></template>
