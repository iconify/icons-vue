<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iinz_lxec.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="iinz_lxec"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:turborepo-light" /></template>
