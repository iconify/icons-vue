<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pp13ncc6i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="pp13ncc6i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:jfrog-connect" /></template>
