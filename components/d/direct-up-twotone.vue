<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gfqrjmb9z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gfqrjmb9z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:direct-up-twotone" /></template>
