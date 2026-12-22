<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/di6rydb5c.css';
import '../../css/m/mo7t5n3sk.css';
import '../../css/u/ucvmwobkg.css';
import '../../css/e/eotmn9b9v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="di6rydb5c"/><path class="mo7t5n3sk"/><path class="ucvmwobkg"/><path class="eotmn9b9v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:knative" /></template>
