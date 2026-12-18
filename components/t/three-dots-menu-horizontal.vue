<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r6_ja7bix.css';
import '../../css/f/fnf0edcfb.css';
import '../../css/v/v96uyobgp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r6_ja7bix"/><path class="fnf0edcfb"/><path class="v96uyobgp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:three-dots-menu-horizontal" /></template>
