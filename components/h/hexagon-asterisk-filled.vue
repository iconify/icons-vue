<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pyll0x52g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pyll0x52g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:hexagon-asterisk-filled" /></template>
