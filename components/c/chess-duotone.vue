<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/l1uw7jbcb.css';
import '../../css/a/ax0y5yb0y.css';
import '../../css/o/o4n3lsb5m.css';
import '../../css/i/i1el7wunl.css';
import '../../css/o/ovd23375v.css';
import '../../css/g/gixp1pb0g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="l1uw7jbcb"/><path class="ax0y5yb0y"/><path class="ax0y5yb0y"/><path class="o4n3lsb5m"/><path class="i1el7wunl"/><path class="ovd23375v"/><path class="gixp1pb0g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:chess-duotone" /></template>
