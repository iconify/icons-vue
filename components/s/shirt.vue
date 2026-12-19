<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/ghucrybfd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ghucrybfd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shirt" /></template>
