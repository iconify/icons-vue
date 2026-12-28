<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gb3o92tnk.css';
import '../../css/q/q6tku1hla.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="gb3o92tnk"/><path class="q6tku1hla"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:staaash-dark" /></template>
