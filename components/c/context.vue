<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s2qa6jb2s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s2qa6jb2s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:context" /></template>
