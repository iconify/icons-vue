<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ifrai5szi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ifrai5szi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:direct-right-broken" /></template>
