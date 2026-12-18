<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gwyv3oqmb.css';
import '../../css/r/rmv-h4bpg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gwyv3oqmb"/><path clip-rule="evenodd" class="rmv-h4bpg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:smart-contract-duo-solid" /></template>
