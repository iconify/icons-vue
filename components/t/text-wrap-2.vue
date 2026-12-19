<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fk1ms9bww.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fk1ms9bww"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:text-wrap-2" /></template>
