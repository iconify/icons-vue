<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xrlyonb5e.css';
import '../../css/c/c8caqzgai.css';
import '../../css/l/l5vc6xb-k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="xrlyonb5e"/><path class="c8caqzgai"/><path class="l5vc6xb-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:de-4x3" /></template>
