<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i825i9bdg.css';
import '../../css/z/zv1oaegyv.css';
import '../../css/b/bk8o6uekz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="i825i9bdg"/><path class="zv1oaegyv"/><path class="bk8o6uekz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:itunes-dark" /></template>
