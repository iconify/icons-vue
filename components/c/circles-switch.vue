<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/ze4kcqb3q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ze4kcqb3q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circles-switch" /></template>
