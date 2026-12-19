<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nvjx72u3b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nvjx72u3b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-code" /></template>
