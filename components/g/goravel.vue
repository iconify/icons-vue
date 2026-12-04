<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o8px3hb-o.css';
import '../../css/z/zf1lt8bvw.css';
import '../../css/k/k3xkpopmq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="o8px3hb-o"/><path class="zf1lt8bvw"/><path class="k3xkpopmq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:goravel" /></template>
