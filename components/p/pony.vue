<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wqvv5acwm.css';
import '../../css/c/cfdifqbqw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="wqvv5acwm"/><path class="cfdifqbqw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:pony" /></template>
