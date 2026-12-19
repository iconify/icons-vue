<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/ze-puh3ir.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ze-puh3ir"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:starburst-up" /></template>
