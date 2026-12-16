<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mat10lbur.css';
import '../../css/n/nn1vofnlb.css';
import '../../css/i/i4-okgbuy.css';
import '../../css/j/j14v8mbeb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mat10lbur wm-k"/><path class="nn1vofnlb wm-k"/><path class="i4-okgbuy wm-k"/><path class="j14v8mbeb wm-a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:ham" /></template>
