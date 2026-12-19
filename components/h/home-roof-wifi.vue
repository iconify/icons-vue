<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gbe8bbbww.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gbe8bbbww"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-roof-wifi" /></template>
