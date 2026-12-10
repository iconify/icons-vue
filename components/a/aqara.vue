<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a20z-17ob.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a20z-17ob"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:aqara" /></template>
