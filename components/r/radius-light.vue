<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t1ur2f9ll.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":560,"height":560};
const content = `<path clip-rule="evenodd" class="t1ur2f9ll"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:radius-light" /></template>
