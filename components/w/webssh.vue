<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mk-glsbmi.css';
import '../../css/o/ounjvng4s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<rect class="mk-glsbmi"/><path class="ounjvng4s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:webssh" /></template>
