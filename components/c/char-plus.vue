<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o09m-_bvw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o09m-_bvw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-plus" /></template>
