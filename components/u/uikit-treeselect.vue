<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xu3tm0b5a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xu3tm0b5a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-treeselect" /></template>
