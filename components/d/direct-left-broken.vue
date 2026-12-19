<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zrstv5b7h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zrstv5b7h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:direct-left-broken" /></template>
