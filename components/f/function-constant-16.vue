<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uckc6ibld.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path clip-rule="evenodd" class="uckc6ibld"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qlementine-icons:function-constant-16" /></template>
