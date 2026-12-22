<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f7ty9sclz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="f7ty9sclz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:shipwright" /></template>
