<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f1epu01hf.css';
import '../../css/a/amj-xlqvt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="f1epu01hf"/><path class="amj-xlqvt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:id-1x1" /></template>
