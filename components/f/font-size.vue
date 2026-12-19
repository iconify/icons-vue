<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hx15n0rls.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hx15n0rls"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:font-size" /></template>
