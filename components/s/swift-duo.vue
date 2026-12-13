<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ev5oft_ks.css';
import '../../css/f/f0k069-_f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ev5oft_ks secondary"/><path class="f0k069-_f primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:swift-duo" /></template>
