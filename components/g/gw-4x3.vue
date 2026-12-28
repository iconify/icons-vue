<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dyvvk6u1k.css';
import '../../css/m/m1g5lgbdl.css';
import '../../css/w/wcvjjkbdh.css';
import '../../css/l/lpwqa5bri.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="dyvvk6u1k"/><path class="m1g5lgbdl"/><path class="wcvjjkbdh"/><path class="lpwqa5bri"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:gw-4x3" /></template>
