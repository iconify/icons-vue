<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aci_b03ha.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aci_b03ha"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:radio-fm" /></template>
