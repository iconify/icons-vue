<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ka2j-7_4y.css';
import '../../css/l/lm6pm0b8y.css';
import '../../css/l/l7h457b2f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="ka2j-7_4y"/><path class="lm6pm0b8y"/><path class="l7h457b2f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:bw-4x3" /></template>
