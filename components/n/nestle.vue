<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b4kn7tbim.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":300,"height":82.413};
const content = `<path class="b4kn7tbim"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:nestle" /></template>
