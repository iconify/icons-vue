<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kb70wf49g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="kb70wf49g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:clock-solid" /></template>
