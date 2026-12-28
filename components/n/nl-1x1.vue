<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fad2-fb2c.css';
import '../../css/f/f8yvg6fch.css';
import '../../css/x/xyokvnbws.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="fad2-fb2c"/><path class="f8yvg6fch"/><path class="xyokvnbws"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:nl-1x1" /></template>
