<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bo8_hwtss.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="bo8_hwtss"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qlementine-icons:arrows-left-right-16" /></template>
