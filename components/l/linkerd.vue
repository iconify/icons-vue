<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a-2-l-9my.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="a-2-l-9my"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:linkerd" /></template>
