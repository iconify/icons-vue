<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zr9u7brqm.css';
import '../../css/a/a8t35zeeh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zr9u7brqm"/><path class="a8t35zeeh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:whatsapp-contrast" /></template>
