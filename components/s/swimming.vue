<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ui2mv8bse.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ui2mv8bse"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:swimming" /></template>
