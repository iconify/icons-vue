<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z7pzii6jk.css';
import '../../css/j/jksntabpd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z7pzii6jk"/><path class="jksntabpd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:cloud-arrow-download-solid" /></template>
