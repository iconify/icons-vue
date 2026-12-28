<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b8b_qy-lb.css';
import '../../css/g/gnhodvpuw.css';
import '../../css/c/cv93njbqw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="b8b_qy-lb"/><path class="gnhodvpuw"/><path class="cv93njbqw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:itunes-light" /></template>
