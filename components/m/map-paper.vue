<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uef5_6y8s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uef5_6y8s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:map-paper" /></template>
