<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ag6ueqbio.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ag6ueqbio"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-greater-than-or-equal" /></template>
