<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dknu93bls.css';
import '../../css/d/dr0k8bchp.css';
import '../../css/e/edgfipssn.css';
import '../../css/n/n93uzxbng.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="dknu93bls"/><path class="dr0k8bchp"/><path class="edgfipssn"/><path class="n93uzxbng"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:ve-1x1" /></template>
