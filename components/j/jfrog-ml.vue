<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gpraa7bji.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="gpraa7bji"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:jfrog-ml" /></template>
