<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o-7o13bwx.css';
import '../../css/j/jumc56bvv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o-7o13bwx"/><path class="jumc56bvv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:log-out-right-contrast" /></template>
