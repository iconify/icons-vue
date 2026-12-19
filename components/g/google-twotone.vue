<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v0_j0cbqg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v0_j0cbqg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:google-twotone" /></template>
