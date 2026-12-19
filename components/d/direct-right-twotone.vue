<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ar9tysbgz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ar9tysbgz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:direct-right-twotone" /></template>
