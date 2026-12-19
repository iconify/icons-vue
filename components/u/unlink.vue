<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ojjy25bzg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ojjy25bzg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:unlink" /></template>
