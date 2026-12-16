<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lidtm5bjt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="lidtm5bjt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:peace-sign" /></template>
