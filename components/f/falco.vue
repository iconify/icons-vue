<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jrty6sbto.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="jrty6sbto"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:falco" /></template>
