<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wjdxyzboa.css';
import '../../css/j/jd6vx1b_a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":786.276,"height":1001};
const content = `<path class="wjdxyzboa"/><path class="jd6vx1b_a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:philips" /></template>
