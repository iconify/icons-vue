<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qw6giccfp.css';
import '../../css/r/rql58zb7o.css';
import '../../css/j/ja-10tt8j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qw6giccfp"/><path class="rql58zb7o"/><path class="ja-10tt8j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:map-solid" /></template>
