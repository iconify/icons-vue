<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f4vfano8a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="f4vfano8a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:googleforms" /></template>
