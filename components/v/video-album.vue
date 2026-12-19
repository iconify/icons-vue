<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nt20fqbwg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nt20fqbwg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:video-album" /></template>
