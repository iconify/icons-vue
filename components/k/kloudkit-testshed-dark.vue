<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x2mw6abuj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="x2mw6abuj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:kloudkit-testshed-dark" /></template>
