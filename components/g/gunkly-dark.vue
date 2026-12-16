<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u106jx6hk.css';
import '../../css/s/skcl65ydi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="u106jx6hk"/><path class="skcl65ydi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:gunkly-dark" /></template>
