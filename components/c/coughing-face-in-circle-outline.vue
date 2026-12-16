<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bnumblbos.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="bnumblbos"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:coughing-face-in-circle-outline" /></template>
