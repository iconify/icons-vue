<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kl6t9qqwz.css';
import '../../css/w/wgsxopbjs.css';
import '../../css/s/sb-ow4v-f.css';
import '../../css/i/if4a8lbhp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<rect class="kl6t9qqwz"/><path class="wgsxopbjs"/><rect class="sb-ow4v-f"/><path class="if4a8lbhp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:dapr" /></template>
