<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/luveq46oc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="luveq46oc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:unlimited" /></template>
